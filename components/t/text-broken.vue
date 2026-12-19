<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/ko_cc-yyr.css';
import '../../css/w/wh3bfzbmn.css';
import '../../css/g/gz6e5vbuc.css';
import '../../css/b/ba6nalbkz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ko_cc-yyr"/><path class="wh3bfzbmn"/><path class="gz6e5vbuc"/><path class="ba6nalbkz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:text-broken" /></template>
