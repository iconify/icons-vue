<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wn2pbh18g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wn2pbh18g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:data-switch-lock" /></template>
