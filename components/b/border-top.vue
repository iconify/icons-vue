<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/puvaopz_f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="puvaopz_f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:border-top" /></template>
