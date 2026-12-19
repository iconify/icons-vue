<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hs4539scf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hs4539scf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mail-lock" /></template>
