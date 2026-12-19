<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/epv9ezscr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="epv9ezscr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diameter" /></template>
