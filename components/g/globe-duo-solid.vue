<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k3c2-zbjm.css';
import '../../css/e/e8o6lzysp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k3c2-zbjm"/><path class="e8o6lzysp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:globe-duo-solid" /></template>
