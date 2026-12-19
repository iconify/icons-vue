<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dgq39tbiw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dgq39tbiw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-corner-chevron-down-left" /></template>
