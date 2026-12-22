<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lq_0o8qhd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="lq_0o8qhd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:knative" /></template>
