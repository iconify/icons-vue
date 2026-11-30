<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/osw9-rb-q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="osw9-rb-q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:triangle" /></template>
