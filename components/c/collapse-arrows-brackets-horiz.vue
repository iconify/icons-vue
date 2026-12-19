<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ua70xhb-c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ua70xhb-c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:collapse-arrows-brackets-horiz" /></template>
