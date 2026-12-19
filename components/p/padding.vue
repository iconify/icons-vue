<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zcoobqb_a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zcoobqb_a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:padding" /></template>
