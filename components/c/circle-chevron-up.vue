<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u3-uggf6w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u3-uggf6w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-chevron-up" /></template>
