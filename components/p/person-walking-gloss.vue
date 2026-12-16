<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/ge_hcob_w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ge_hcob_w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:person-walking-gloss" /></template>
