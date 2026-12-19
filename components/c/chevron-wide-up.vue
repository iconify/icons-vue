<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zeu_yibdt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zeu_yibdt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-wide-up" /></template>
