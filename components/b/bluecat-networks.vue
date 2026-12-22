<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a37ajylas.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="a37ajylas"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:bluecat-networks" /></template>
