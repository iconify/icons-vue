<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hivyiobii.css';
import '../../css/b/bk0ffll6i.css';
import '../../css/k/k1el0dv6q.css';
import '../../css/t/tlcwxh30o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="hivyiobii"/><path class="bk0ffll6i"/><path class="k1el0dv6q"/><path class="tlcwxh30o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:bs-4x3" /></template>
