<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n0q6hxm5h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n0q6hxm5h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:moon" /></template>
