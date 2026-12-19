<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kumj_zbxg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kumj_zbxg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-zebra-rows" /></template>
