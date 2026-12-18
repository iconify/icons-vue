<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jwzt44d_l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="jwzt44d_l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:atlassian-statuspage-dark" /></template>
