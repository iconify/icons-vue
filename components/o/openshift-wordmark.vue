<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z7qd-fbmu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="z7qd-fbmu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:openshift-wordmark" /></template>
