<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o96ysfb-c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o96ysfb-c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-left-line-s" /></template>
