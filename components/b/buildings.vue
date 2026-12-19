<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r_ihv6cfi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r_ihv6cfi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:buildings" /></template>
