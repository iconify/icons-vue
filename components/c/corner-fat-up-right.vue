<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g80d7hbdo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g80d7hbdo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:corner-fat-up-right" /></template>
