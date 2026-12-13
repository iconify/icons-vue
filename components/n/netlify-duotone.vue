<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wf5cejb-a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="primary wf5cejb-a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:netlify-duotone" /></template>
