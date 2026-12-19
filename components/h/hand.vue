<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ajk35yb7p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ajk35yb7p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hand" /></template>
