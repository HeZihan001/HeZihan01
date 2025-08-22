#ifndef SHAPE_RESULT_FORMATTER_H
#define SHAPE_RESULT_FORMATTER_H
#include <string>
#include <vector>
#include <iomanip>
#include <sstream>
#include <iostream>
// 图形结果格式化与显示类
class ShapeResultFormatter {
public:    
// 格式化并显示结果    
// 参数: 图形类型, 输入的长度列表, 计算得到的面积    
static void displayResult(const std::string& shapeType,                              
const std::vector<double>& dimensions,                              
double area);        
// 仅格式化结果，返回字符串（便于测试或其他显示方式）    
static std::string formatResult(const std::string& shapeType,                                    
const std::vector<double>& dimensions,                                    
double area);
private:    
// 格式化单个数值（保留3位小数）    
static std::string formatNumber(double value);
};
#endif // SHAPE_RESULT_FORMATTER_H