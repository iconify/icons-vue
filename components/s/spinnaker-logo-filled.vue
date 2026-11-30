<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ovh35z7vd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ovh35z7vd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:spinnaker-logo-filled" /></template>
