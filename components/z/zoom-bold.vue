<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pp6_pqf-o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pp6_pqf-o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:zoom-bold" /></template>
