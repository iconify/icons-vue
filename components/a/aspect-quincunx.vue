<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lrjcddw_u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lrjcddw_u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:aspect-quincunx" /></template>
