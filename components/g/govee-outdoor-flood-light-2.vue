<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/ze-rftf-l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ze-rftf-l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:govee-outdoor-flood-light-2" /></template>
