<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pzrh21_lq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pzrh21_lq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mail-forward" /></template>
