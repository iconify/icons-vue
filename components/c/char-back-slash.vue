<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zj71c3bbr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zj71c3bbr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-back-slash" /></template>
