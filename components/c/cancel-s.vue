<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fgp9ndbit.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fgp9ndbit"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cancel-s" /></template>
