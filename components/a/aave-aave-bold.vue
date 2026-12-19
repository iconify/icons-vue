<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b4db-achd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b4db-achd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:aave-aave-bold" /></template>
