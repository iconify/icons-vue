<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z7h4embzs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z7h4embzs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:atom" /></template>
