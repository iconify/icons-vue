<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gar8qdb9a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="gar8qdb9a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:haben-dark" /></template>
