<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j-4tfybca.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j-4tfybca"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-forward-slash" /></template>
