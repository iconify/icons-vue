<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bij794wem.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bij794wem"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:conjunction" /></template>
