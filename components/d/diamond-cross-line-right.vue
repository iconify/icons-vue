<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/seyb144qk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="seyb144qk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamond-cross-line-right" /></template>
