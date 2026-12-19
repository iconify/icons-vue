<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d9t89jbhl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d9t89jbhl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:computer-arrow-right" /></template>
