<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zgwebzr5b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zgwebzr5b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sanity-logo" /></template>
