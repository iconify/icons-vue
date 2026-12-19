<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d6zg5lb0b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d6zg5lb0b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-merge-center" /></template>
