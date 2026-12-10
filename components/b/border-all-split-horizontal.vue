<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hybva0bra.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hybva0bra"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:border-all-split-horizontal" /></template>
