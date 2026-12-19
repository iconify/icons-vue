<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/glnzxlb8t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="glnzxlb8t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-key" /></template>
