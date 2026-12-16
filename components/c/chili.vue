<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rth7w3b1s.css';
import '../../css/o/om4ip0b0n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rth7w3b1s wm-k"/><path class="om4ip0b0n wm-a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:chili" /></template>
