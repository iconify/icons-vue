<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jdseac6kc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jdseac6kc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-triangle-right" /></template>
