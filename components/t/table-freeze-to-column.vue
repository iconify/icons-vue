<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fxmdik31b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fxmdik31b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-freeze-to-column" /></template>
