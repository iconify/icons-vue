<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h0_8wwudb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h0_8wwudb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:database-clock" /></template>
