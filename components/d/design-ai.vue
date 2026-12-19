<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pl09bqw7c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pl09bqw7c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:design-ai" /></template>
