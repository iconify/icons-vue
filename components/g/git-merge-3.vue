<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iw5khibrn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iw5khibrn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:git-merge-3" /></template>
