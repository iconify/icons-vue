<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/de2ulzp7y.css';
import '../../css/h/h964whx4n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="de2ulzp7y"/><path class="h964whx4n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:kiosk-satellite-dark" /></template>
