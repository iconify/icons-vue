<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/isd0c3b3c.css';
import '../../css/b/b5z_ai9mi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="isd0c3b3c"/><path class="b5z_ai9mi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:briefcase-job-contrast" /></template>
