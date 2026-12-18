<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ejf5xccwn.css';
import '../../css/q/qn-1hhb0u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ejf5xccwn"/><path class="qn-1hhb0u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:briefcase-job-solid" /></template>
