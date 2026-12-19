<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wjy_5i1lx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wjy_5i1lx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-letter-f" /></template>
