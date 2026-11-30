<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hzs0_kvgj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hzs0_kvgj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:corner-up-right" /></template>
