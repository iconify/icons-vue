<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hrgjjjcsx.css';
import '../../css/b/b8t7otk6l.css';
import '../../css/g/gj5j6cbpo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hrgjjjcsx"/><path class="b8t7otk6l"/><path class="gj5j6cbpo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:search-zoom-out-2-broken" /></template>
