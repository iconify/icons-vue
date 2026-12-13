<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vc18babii.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="vc18babii"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:jfrog-artifactory-light" /></template>
