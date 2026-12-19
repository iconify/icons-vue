<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/db16wr__s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="db16wr__s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-corner-down-right" /></template>
