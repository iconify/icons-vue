<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gdb4habuw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gdb4habuw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:current-direct" /></template>
