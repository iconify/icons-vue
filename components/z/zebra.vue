<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/ezhuknb0i.css';
import '../../css/c/ch02wabht.css';
import '../../css/w/w8oc5dxpx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ezhuknb0i"/><path class="ch02wabht"/><circle class="w8oc5dxpx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:zebra" /></template>
