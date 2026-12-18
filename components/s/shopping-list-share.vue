<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/ysh14hbli.css';
import '../../css/k/k8e0vubqu.css';
import '../../css/p/pb8op5b7k.css';
import '../../css/c/c9uapbcsj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ysh14hbli"/><path class="k8e0vubqu"/><circle class="pb8op5b7k"/><path class="c9uapbcsj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:shopping-list-share" /></template>
