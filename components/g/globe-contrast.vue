<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oy3iymb7t.css';
import '../../css/g/gicd6abdk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oy3iymb7t"/><path class="gicd6abdk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:globe-contrast" /></template>
