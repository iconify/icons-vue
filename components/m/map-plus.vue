<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/q/q8maxabas.css';
import '../../css/b/bk3nycbkz.css';
import '../../css/x/xsad2ybuk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="q8maxabas"/><path class="bk3nycbkz"/><path class="xsad2ybuk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:map-plus" /></template>
