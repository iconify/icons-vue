<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/opgr9y3rd.css';
import '../../css/o/o7kgjzu4r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="opgr9y3rd"/><path class="o7kgjzu4r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:bug-off-filled" /></template>
