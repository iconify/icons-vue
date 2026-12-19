<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kpt2-buix.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kpt2-buix"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:list-check-4" /></template>
