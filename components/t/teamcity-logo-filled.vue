<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x9q5x5rnr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x9q5x5rnr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:teamcity-logo-filled" /></template>
