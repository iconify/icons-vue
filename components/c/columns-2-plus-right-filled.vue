<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b_xr6bbhg.css';
import '../../css/y/yydnv8u2g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b_xr6bbhg"/><path class="yydnv8u2g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:columns-2-plus-right-filled" /></template>
