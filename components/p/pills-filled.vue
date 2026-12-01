<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ahyp-6eoa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ahyp-6eoa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:pills-filled" /></template>
