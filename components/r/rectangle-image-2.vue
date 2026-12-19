<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tps6g64jf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tps6g64jf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-image-2" /></template>
