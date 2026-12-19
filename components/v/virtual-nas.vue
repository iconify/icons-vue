<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g9kw75brt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g9kw75brt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:virtual-nas" /></template>
