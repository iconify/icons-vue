<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nwl9isn6i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nwl9isn6i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-border-sheet-all" /></template>
