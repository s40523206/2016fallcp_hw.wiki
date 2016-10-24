
自學能力(英文+知識)+程式能力(邏輯+數學)+想像力(勇於挑戰)=創造力

想像力---因想而成像，思令其成真

程式能力-利用工具安排規劃  特定格式化流程的能力

口語  文字  2D  3D  理論分析  實體操作

使用工具:電腦網路


data3 = open("w6_group.txt").read()
print =(data3)
group = data3.splitlines()
result_g = []
for line in group:
    sline = line.spilt( ",")
    for m in sline:
        result_g.append(m)
    print(result_g)
