<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yhu9ory2e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yhu9ory2e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-freeze-first-row" /></template>
