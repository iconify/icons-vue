<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/je8k9dsoc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="je8k9dsoc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-up-line" /></template>
