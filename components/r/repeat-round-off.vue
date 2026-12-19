<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/az6s7zknw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="az6s7zknw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:repeat-round-off" /></template>
