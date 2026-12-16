<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mcv9-ibkg.css';
import '../../css/i/id927zb3e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="mcv9-ibkg"/><path class="id927zb3e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:ca-4x3" /></template>
