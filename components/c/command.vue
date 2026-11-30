<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/ds_uahb-o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ds_uahb-o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:command" /></template>
