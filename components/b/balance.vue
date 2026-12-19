<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/otayc9b9s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="otayc9b9s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:balance" /></template>
