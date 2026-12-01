<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/obm3q9bdi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="obm3q9bdi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:mood-tongue-filled" /></template>
