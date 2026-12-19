<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b4lolbcet.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b4lolbcet"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-line-up" /></template>
