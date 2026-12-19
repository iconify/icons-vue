<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hnzh6cbnk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hnzh6cbnk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:menu-unfold-2" /></template>
