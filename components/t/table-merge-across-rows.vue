<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lzho7sb_u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lzho7sb_u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-merge-across-rows" /></template>
