<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kk1m1lwlp.css';
import '../../css/v/va5sox33o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kk1m1lwlp"/><path class="va5sox33o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:cloud-upload-filled" /></template>
