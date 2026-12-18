<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qs4kv_bex.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qs4kv_bex"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:link-slant" /></template>
