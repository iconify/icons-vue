<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r9ugerbcq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r9ugerbcq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:border-all-open-right" /></template>
