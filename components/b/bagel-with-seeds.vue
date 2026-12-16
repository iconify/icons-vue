<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dcpq3bdjk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="dcpq3bdjk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:bagel-with-seeds" /></template>
