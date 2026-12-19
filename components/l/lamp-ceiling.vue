<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/prd2lfbrb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="prd2lfbrb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:lamp-ceiling" /></template>
