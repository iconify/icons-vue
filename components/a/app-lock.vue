<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bt1fb2b-p.css';
import '../../css/b/bjnau_7ip.css';
import '../../css/l/ls5jzjbsw.css';
import '../../css/z/zjyowacfw.css';
import '../../css/x/xhowx-bcx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="bt1fb2b-p"/><rect class="bjnau_7ip"/><rect class="ls5jzjbsw"/><rect class="zjyowacfw"/><path class="xhowx-bcx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:app-lock" /></template>
