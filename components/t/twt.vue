<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/egbow5bcp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="egbow5bcp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="token:twt" /></template>
