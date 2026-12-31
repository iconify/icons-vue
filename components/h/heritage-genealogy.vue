<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f36tfjbpm.css';
import '../../css/x/xujrmmk8q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="f36tfjbpm"/><path class="xujrmmk8q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:heritage-genealogy" /></template>
