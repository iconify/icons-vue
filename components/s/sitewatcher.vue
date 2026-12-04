<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t73sy26fo.css';
import '../../css/h/h4wndibgg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="t73sy26fo"/><circle class="h4wndibgg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:sitewatcher" /></template>
