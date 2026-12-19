<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rqah3elea.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rqah3elea"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:anchor-3" /></template>
