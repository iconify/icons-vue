<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nb5onub7b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nb5onub7b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-arrow-left" /></template>
