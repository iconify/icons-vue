<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jlslx5-rc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jlslx5-rc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:lock-round-open" /></template>
