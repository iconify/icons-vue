<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rhkb2ib7s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rhkb2ib7s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-letter-y" /></template>
