<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bwdsfnb5g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bwdsfnb5g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-vert-line" /></template>
