<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nab1g79tt.css';
import '../../css/x/xtxuaub7x.css';
import '../../css/x/x2lfwobhc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="nab1g79tt"/><path class="xtxuaub7x"/><circle class="x2lfwobhc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:user-journey" /></template>
