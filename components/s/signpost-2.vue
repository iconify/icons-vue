<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zeqy2bimh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zeqy2bimh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:signpost-2" /></template>
