import struct
import os

def file_to_binary(filename):
    with open(filename, 'rb') as f:
        binary_data = f.read()
    return binary_data

def binary_to_file(binary_data, filename):
    with open(filename, 'wb') as f:
        f.write(binary_data)

def convert_file_to_binary_and_back(filename):
    binary_data = file_to_binary(filename)
    binary_string = binary_data.hex() # 将二进制数据转换为十六进制字符串
    binary_array = [binary_string[i:i+2] for i in range(0, len(binary_string), 2)] # 将字符串拆分成两个字符的数组
    binary_integer_array = [int(b, 16) for b in binary_array] # 将每个十六进制字符转换为十进制整数，并创建数组
    binary_format = 'B'*len(binary_integer_array) # 设置用于打包的格式字符串
    binary_packed_data = struct.pack(binary_format, *binary_integer_array) # 将整数数组打包成二进制数据
    binary_packed_data_size = os.path.getsize(filename) # 获取原始文件大小以进行比较
    if len(binary_packed_data) == binary_packed_data_size: # 比较原始文件和打包后的数据大小以确保在转换过程中没有丢失任何数据
        binary_packed_data_unpacked = struct.unpack(binary_format, binary_packed_data) # 解包二进制数据
        binary_packed_data_unpacked_hex = ''.join([hex(b)[2:].zfill(2) for b in binary_packed_data_unpacked]) # 将解包后的数据转换回十六进制字符串
        binary_packed_data_unpacked_hex_bytes = bytes.fromhex(binary_packed_data_unpacked_hex) # 将十六进制字符串转换回字节数组
        binary_to_file(binary_packed_data_unpacked_hex_bytes, 'new_'+filename) # 将字节数组写入新文件
        print('文件已成功转换为二进制1和0，并还原为原始文件:', 'new_'+filename)
    else:
        print('在转换过程中出现了损坏！')

if __name__ == '__main__':
    convert_file_to_binary_and_back('example.pdf')