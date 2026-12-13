<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ei1l7cc7s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="ei1l7cc7s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:jfrog-artifactory" /></template>
