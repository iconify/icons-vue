<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jf4zw8t1d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jf4zw8t1d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:notebook-2" /></template>
