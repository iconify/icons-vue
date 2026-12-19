<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lnrpxbcna.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lnrpxbcna"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-masonry-2" /></template>
