<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b06hwulxb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b06hwulxb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-down-right-up-left" /></template>
