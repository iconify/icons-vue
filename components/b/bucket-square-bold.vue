<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rzo72qb5y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rzo72qb5y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:bucket-square-bold" /></template>
