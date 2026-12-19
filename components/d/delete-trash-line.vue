<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n0o-e8bgu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n0o-e8bgu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:delete-trash-line" /></template>
